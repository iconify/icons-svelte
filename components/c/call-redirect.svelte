<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/n97d7xeyd.css';
import '../../css/f/fpzlt2bce.css';
import '../../css/e/et7zqubme.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="n97d7xeyd"/><path class="fpzlt2bce"/><path class="et7zqubme"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:call-redirect" {...props}></Icon>
