<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hsfgctoly.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/u36big2va.css';
import '../../css/u/uinohok0v.css';
import '../../css/h/h4nr7jkhi.css';
import '../../css/f/frznwwf9h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hsfgctoly secondary"/><g class="dt0cm9dhy primary"><path class="u36big2va"/><path class="uinohok0v"/><path class="h4nr7jkhi"/><path class="frznwwf9h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:self-hosting-duo" {...props}></Icon>
