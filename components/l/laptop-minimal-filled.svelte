<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tikd98e_a.css';
import '../../css/g/g5yevhbzo.css';
import '../../css/h/ho5z2rxiq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tikd98e_a"/><path class="g5yevhbzo"/><path class="ho5z2rxiq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:laptop-minimal-filled" {...props}></Icon>
