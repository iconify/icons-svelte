<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/a/aubzk2bmw.css';
import '../../css/y/yzm7qgzfr.css';
import '../../css/d/dipg53bkf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="aubzk2bmw"/><path class="yzm7qgzfr"/><path class="dipg53bkf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:volume-high" {...props}></Icon>
