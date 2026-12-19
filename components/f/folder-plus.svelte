<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i_w9qsifk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i_w9qsifk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-plus" {...props}></Icon>
