<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pxyheqb6v.css';
import '../../css/v/vyhjf7bjg.css';
import '../../css/l/l91rijohg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pxyheqb6v"/><path class="vyhjf7bjg"/><path class="l91rijohg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:photoshop-twotone" {...props}></Icon>
