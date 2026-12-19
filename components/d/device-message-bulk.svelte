<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/ihx2vebka.css';
import '../../css/w/wjinplbks.css';
import '../../css/u/u48279bbe.css';
import '../../css/f/f85ykkbjy.css';
import '../../css/b/b7uwofb6q.css';
import '../../css/o/ogkydgbbi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ihx2vebka"/><path class="wjinplbks"/><path class="u48279bbe"/><path class="f85ykkbjy"/><path class="b7uwofb6q"/><path class="ogkydgbbi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:device-message-bulk" {...props}></Icon>
