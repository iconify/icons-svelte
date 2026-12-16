<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mri8wzt3n.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/q5qo60b5l.css';
import '../../css/s/s6ve_lebn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mri8wzt3n secondary"/><g class="dt0cm9dhy primary"><path class="q5qo60b5l"/><path class="s6ve_lebn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:headlight-low-duo" {...props}></Icon>
