<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kqenedcsy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kqenedcsy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-psd" {...props}></Icon>
