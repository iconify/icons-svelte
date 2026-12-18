<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/ch28jmb4w.css';
import '../../css/s/sul8xtbfm.css';
import '../../css/u/umzeb1b-s.css';
import '../../css/i/i2zjz-hmw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ch28jmb4w"/><path class="sul8xtbfm"/><path class="umzeb1b-s"/><path class="i2zjz-hmw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:document-holder-remove" {...props}></Icon>
