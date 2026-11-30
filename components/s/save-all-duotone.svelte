<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/ms_pyhbht.css';
import '../../css/y/yhtsec-5q.css';
import '../../css/g/gcj3mbb0a.css';
import '../../css/t/t3w8yqyck.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ms_pyhbht"/><path class="yhtsec-5q"/><path class="gcj3mbb0a"/><path class="t3w8yqyck"/><path class="ms_pyhbht"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:save-all-duotone" {...props}></Icon>
