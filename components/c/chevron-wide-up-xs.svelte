<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qdy8olb3p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qdy8olb3p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-wide-up-xs" {...props}></Icon>
