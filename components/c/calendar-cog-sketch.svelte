<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/z/zffbq5bgd.css';
import '../../css/h/h1wv8ibzq.css';
import '../../css/v/vimdwrbtz.css';
import '../../css/u/ugweh01dp.css';
import '../../css/u/ul437lbcf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="zffbq5bgd"/><path class="h1wv8ibzq wm-k"/><path class="vimdwrbtz wm-a"/><path class="ugweh01dp wm-k"/><path class="ul437lbcf wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:calendar-cog-sketch" {...props}></Icon>
