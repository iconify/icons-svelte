<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n4ylghbpm.css';
import '../../css/n/npqzqub_t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n4ylghbpm"/><path class="npqzqub_t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:medicine-pill-capsule-duo-stroke" {...props}></Icon>
