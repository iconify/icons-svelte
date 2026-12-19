<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/q1gvnkeuc.css';
import '../../css/s/sphtaub1i.css';
import '../../css/s/spukp17pr.css';
import '../../css/h/h2h8ltbrw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="q1gvnkeuc"/><path class="sphtaub1i"/><path class="spukp17pr"/><path class="h2h8ltbrw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:user-tick" {...props}></Icon>
