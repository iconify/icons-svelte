<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vi05_d4yr.css';
import '../../css/r/r2bwvtoqv.css';
import '../../css/n/n0ucn-0xs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vi05_d4yr"/><path class="r2bwvtoqv"/><path class="vi05_d4yr"/><path class="n0ucn-0xs"/><path class="r2bwvtoqv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:between-vertical-end-duotone" {...props}></Icon>
