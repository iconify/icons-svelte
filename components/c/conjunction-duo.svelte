<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qvnq-4bzg.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/aw4yrvbvo.css';
import '../../css/i/iyuyisvdv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qvnq-4bzg secondary"/><g class="dt0cm9dhy primary"><path class="aw4yrvbvo"/><path class="iyuyisvdv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:conjunction-duo" {...props}></Icon>
