<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u29luy42p.css';
import '../../css/f/f3kezqm4l.css';
import '../../css/w/w2wsq6bui.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u29luy42p"/><path class="f3kezqm4l"/><path class="w2wsq6bui"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:percent" {...props}></Icon>
