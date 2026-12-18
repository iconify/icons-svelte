<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xqsl5rbyk.css';
import '../../css/u/u0p4dnjby.css';
import '../../css/x/x9v2hswdj.css';
import '../../css/x/xsvlo5liw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xqsl5rbyk"/><path class="u0p4dnjby"/><path class="x9v2hswdj"/><path class="xsvlo5liw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:photo-image-plus-duo-solid" {...props}></Icon>
