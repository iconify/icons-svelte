<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/t/to5qh4beu.css';
import '../../css/j/jyq1oebcv.css';
import '../../css/a/a3u1v1owe.css';
import '../../css/z/zphtckb1h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="to5qh4beu"/><path class="jyq1oebcv"/><path class="a3u1v1owe"/><path class="zphtckb1h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:safe" {...props}></Icon>
