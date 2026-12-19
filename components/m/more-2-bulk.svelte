<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/c1gmvpbxq.css';
import '../../css/o/o1to14b6g.css';
import '../../css/i/ia0q3cilj.css';
import '../../css/k/kbn-9ac8u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c1gmvpbxq"/><path class="o1to14b6g"/><path class="ia0q3cilj"/><path class="kbn-9ac8u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:more-2-bulk" {...props}></Icon>
