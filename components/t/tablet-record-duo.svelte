<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/birw7sbpe.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/k1hhh3sgw.css';
import '../../css/o/oqa_14bzb.css';
import '../../css/i/i0k_qebez.css';
import '../../css/p/p5wrtcb1s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="birw7sbpe secondary"/><g class="dt0cm9dhy primary"><path class="k1hhh3sgw"/><path class="oqa_14bzb"/><path class="i0k_qebez"/><path class="p5wrtcb1s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:tablet-record-duo" {...props}></Icon>
