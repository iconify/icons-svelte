<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pnd2rt8_q.css';
import '../../css/b/byb8j8b_s.css';
import '../../css/q/qn7x3zbcb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pnd2rt8_q"/><path class="byb8j8b_s"/><path class="qn7x3zbcb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:filter-vertical-duo-stroke" {...props}></Icon>
