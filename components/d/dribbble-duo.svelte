<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ue-y_qbxn.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/v1ov_2b_c.css';
import '../../css/e/e_f664fei.css';
import '../../css/k/kh56w5n2z.css';
import '../../css/z/zwh14-nfh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary ue-y_qbxn"/><g class="dt0cm9dhy primary"><path class="v1ov_2b_c"/><path class="e_f664fei"/><path class="kh56w5n2z"/><path class="zwh14-nfh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:dribbble-duo" {...props}></Icon>
