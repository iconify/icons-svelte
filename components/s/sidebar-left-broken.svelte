<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c-gmnvbvz.css';
import '../../css/p/pq9ugkbqu.css';
import '../../css/s/swhxccbhb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c-gmnvbvz"/><path class="pq9ugkbqu"/><path class="swhxccbhb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sidebar-left-broken" {...props}></Icon>
