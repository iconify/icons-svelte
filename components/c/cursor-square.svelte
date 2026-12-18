<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/m/mu0kftsdd.css';
import '../../css/n/nbp8albun.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="mu0kftsdd"/><path class="nbp8albun"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cursor-square" {...props}></Icon>
