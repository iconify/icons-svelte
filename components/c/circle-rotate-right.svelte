<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rpnn7sbys.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rpnn7sbys"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-rotate-right" {...props}></Icon>
