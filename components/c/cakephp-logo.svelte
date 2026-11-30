<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qt-7ffxgr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qt-7ffxgr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cakephp-logo" {...props}></Icon>
