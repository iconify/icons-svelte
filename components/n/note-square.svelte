<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sul8xtbfm.css';
import '../../css/q/qc-2beb3c.css';
import '../../css/m/m5g0owofy.css';
import '../../css/q/qk2usu8zm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sul8xtbfm"/><path class="qc-2beb3c"/><path class="m5g0owofy"/><path class="qk2usu8zm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:note-square" {...props}></Icon>
