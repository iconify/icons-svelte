<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nuww82qsb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nuww82qsb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:scan-aim-round" {...props}></Icon>
