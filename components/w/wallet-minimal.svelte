<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/s/s3kmsqrwk.css';
import '../../css/v/vu2ebylky.css';
import '../../css/y/ym_j7vk1i.css';
import '../../css/o/oy7z0p61a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="s3kmsqrwk wm-shadow"/><path class="vu2ebylky wm-shadow"/><path class="ym_j7vk1i"/><path class="oy7z0p61a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:wallet-minimal" {...props}></Icon>
