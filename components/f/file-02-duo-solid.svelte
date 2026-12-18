<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s063-uwug.css';
import '../../css/a/ald_0__xv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s063-uwug"/><path class="ald_0__xv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:file-02-duo-solid" {...props}></Icon>
