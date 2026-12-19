<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/naqp7sb5b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="naqp7sb5b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-settings" {...props}></Icon>
