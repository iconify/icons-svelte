<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/c/c1784nbdd.css';
import '../../css/o/oj6wuwbve.css';
import '../../css/w/wg05s1fsx.css';
import '../../css/e/eaauecbwj.css';
import '../../css/v/vvx5zcbvx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="c1784nbdd wm-shadow"/><path class="oj6wuwbve wm-shadow"/><path class="wg05s1fsx"/><path class="eaauecbwj"/><path class="vvx5zcbvx wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:message-circle-off" {...props}></Icon>
