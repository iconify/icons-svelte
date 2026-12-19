<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b767njbjx.css';
import '../../css/a/aw-a4qbdh.css';
import '../../css/x/xltv5l6oc.css';
import '../../css/f/fn3bu_3lm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b767njbjx"/><path class="aw-a4qbdh"/><path class="xltv5l6oc"/><path class="fn3bu_3lm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:profile-2user-broken" {...props}></Icon>
