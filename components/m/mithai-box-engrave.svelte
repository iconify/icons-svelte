<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/ury7mjbix.css';
import '../../css/l/l6vejcc9t.css';
import '../../css/g/go_g5ir5y.css';
import '../../css/a/a3d0iebht.css';
import '../../css/y/y5ydkbbqs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ury7mjbix wm-k"/><path class="l6vejcc9t wm-a"/><path class="go_g5ir5y wm-shadow"/><path class="a3d0iebht wm-k"/><path class="wm-a y5ydkbbqs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:mithai-box-engrave" {...props}></Icon>
