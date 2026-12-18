<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/odc7cobwc.css';
import '../../css/j/jkd__o1fl.css';
import '../../css/o/oh-a85bpt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="odc7cobwc"/><path class="jkd__o1fl"/><path class="oh-a85bpt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:voicemail" {...props}></Icon>
