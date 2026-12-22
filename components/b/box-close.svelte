<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pmw2xocqp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pmw2xocqp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:box-close" {...props}></Icon>
