<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/om4lnzbpu.css';
import '../../css/o/oth6djvqp.css';
import '../../css/a/ancfnub6u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="om4lnzbpu"/><path class="oth6djvqp"/><path class="ancfnub6u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:split-view" {...props}></Icon>
