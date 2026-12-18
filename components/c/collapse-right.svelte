<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/s/s0nimabca.css';
import '../../css/f/fowo-6w1j.css';
import '../../css/r/rbwncubek.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="s0nimabca"/><path class="fowo-6w1j"/><path class="rbwncubek"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:collapse-right" {...props}></Icon>
