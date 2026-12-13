<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d468q477d.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/a7-w2521c.css';
import '../../css/d/dtf5bxb-p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d468q477d secondary"/><g class="dt0cm9dhy primary"><path class="a7-w2521c"/><path class="dtf5bxb-p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:mastercard-duo" {...props}></Icon>
