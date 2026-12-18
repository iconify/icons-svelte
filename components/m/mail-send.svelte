<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/p/pgx5v6bne.css';
import '../../css/e/e8tkabp9z.css';
import '../../css/l/lnjub1b_g.css';
import '../../css/g/g5lqa5_oe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="pgx5v6bne"/><path class="e8tkabp9z"/><path class="lnjub1b_g"/><path class="g5lqa5_oe"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:mail-send" {...props}></Icon>
