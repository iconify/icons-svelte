<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/we_qcx-bt.css';
import '../../css/f/fcz3-wtnx.css';
import '../../css/q/q-9nypbtt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="we_qcx-bt"/><path class="fcz3-wtnx"/><path class="q-9nypbtt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:git-commit" {...props}></Icon>
