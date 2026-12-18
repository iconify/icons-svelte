<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/azmd11b2o.css';
import '../../css/o/oh4mirbli.css';
import '../../css/o/o77615sih.css';
import '../../css/j/jm7hdcb2p.css';
import '../../css/h/haj028e2e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="azmd11b2o"/><path class="oh4mirbli"/><path class="o77615sih"/><path class="jm7hdcb2p"/><path class="haj028e2e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:broadcast" {...props}></Icon>
