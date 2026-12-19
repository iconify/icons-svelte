<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/obyje1bbf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="obyje1bbf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:airpod-case-charging" {...props}></Icon>
