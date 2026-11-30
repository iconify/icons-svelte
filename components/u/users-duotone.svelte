<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uhjfhlbho.css';
import '../../css/n/nyeqy1xus.css';
import '../../css/o/o2dydi33t.css';
import '../../css/y/yb_psc08v.css';
import '../../css/f/f6xw9_02q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="uhjfhlbho"/><path class="nyeqy1xus"/><path class="o2dydi33t"/><path class="yb_psc08v"/><path class="f6xw9_02q"/><path class="nyeqy1xus"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:users-duotone" {...props}></Icon>
