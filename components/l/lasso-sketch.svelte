<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/o/otjkk3bkk.css';
import '../../css/u/uyyj_dkkx.css';
import '../../css/e/e3vjsfp6p.css';
import '../../css/b/brx0u2igs.css';
import '../../css/r/r-5ep7bmy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="otjkk3bkk wm-k"/><path class="uyyj_dkkx wm-k"/><path class="e3vjsfp6p wm-k"/><path class="brx0u2igs wm-a"/><path class="r-5ep7bmy wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:lasso-sketch" {...props}></Icon>
