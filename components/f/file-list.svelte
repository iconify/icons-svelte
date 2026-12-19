<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/su0hbb-an.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="su0hbb-an"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-list" {...props}></Icon>
