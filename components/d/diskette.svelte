<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kxwwyqa6e.css';
import '../../css/g/gsh-v8b3h.css';
import '../../css/o/om1h6gbjj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kxwwyqa6e"/><path class="gsh-v8b3h"/><path class="om1h6gbjj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:diskette" {...props}></Icon>
