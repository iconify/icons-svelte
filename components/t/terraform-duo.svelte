<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gsr6d2bxb.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uw25q2bnw.css';
import '../../css/t/ts3j59bli.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gsr6d2bxb secondary"/><g class="dt0cm9dhy primary"><path class="uw25q2bnw"/><path class="ts3j59bli"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:terraform-duo" {...props}></Icon>
