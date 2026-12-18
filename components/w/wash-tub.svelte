<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/ef93dmbie.css';
import '../../css/c/cf9e4ucyv.css';
import '../../css/e/ekpdw-ouy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ef93dmbie"/><path class="cf9e4ucyv"/><circle class="ekpdw-ouy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:wash-tub" {...props}></Icon>
