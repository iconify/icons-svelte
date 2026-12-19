<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jcehq2bhq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jcehq2bhq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:plug" {...props}></Icon>
