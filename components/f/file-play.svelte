<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/inwos64jj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="inwos64jj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-play" {...props}></Icon>
