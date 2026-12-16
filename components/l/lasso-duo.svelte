<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zdiw1wg8u.css';
import '../../css/j/jbp496b2r.css';
import '../../css/d/dyi7jvbcs.css';
import '../../css/j/jlmk075wa.css';
import '../../css/l/lmlnicbkp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wm-k zdiw1wg8u"/><path class="jbp496b2r wm-k"/><path class="dyi7jvbcs wm-k"/><path class="jlmk075wa wm-a"/><path class="lmlnicbkp wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:lasso-duo" {...props}></Icon>
