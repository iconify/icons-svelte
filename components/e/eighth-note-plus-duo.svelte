<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j3g1yccwp.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wohw-9bms.css';
import '../../css/s/sqs9l3cdu.css';
import '../../css/u/u27_bjb5v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j3g1yccwp secondary"/><g class="dt0cm9dhy primary"><path class="wohw-9bms"/><path class="sqs9l3cdu"/><path class="u27_bjb5v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:eighth-note-plus-duo" {...props}></Icon>
