<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/e/efjl3-b7x.css';
import '../../css/d/dk9kf9mrw.css';
import '../../css/f/fowo-6w1j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="efjl3-b7x"/><path class="dk9kf9mrw"/><path class="fowo-6w1j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:collapse-left" {...props}></Icon>
