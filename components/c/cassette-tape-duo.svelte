<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/td00sn06k.css';
import '../../css/x/x7pss7bsx.css';
import '../../css/e/euj49csjz.css';
import '../../css/q/q42wfzg7y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="td00sn06k"/><path class="wm-a x7pss7bsx"/><path class="euj49csjz"/><path class="q42wfzg7y wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:cassette-tape-duo" {...props}></Icon>
