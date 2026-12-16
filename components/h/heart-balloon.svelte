<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/whr7qnb5f.css';
import '../../css/t/t11gdq5iw.css';
import '../../css/c/c8x18gbmy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="whr7qnb5f wm-k"/><path class="t11gdq5iw wm-k"/><path class="c8x18gbmy wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:heart-balloon" {...props}></Icon>
