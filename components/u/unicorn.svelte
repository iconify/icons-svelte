<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u-kfg9muy.css';
import '../../css/r/r3m8dta_z.css';
import '../../css/f/fyhrnbgdw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u-kfg9muy"/><path class="r3m8dta_z"/><circle class="fyhrnbgdw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:unicorn" {...props}></Icon>
