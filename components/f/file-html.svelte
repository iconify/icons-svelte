<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ic_6_4b3y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ic_6_4b3y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-html" {...props}></Icon>
