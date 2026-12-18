<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bzds2mnpm.css';
import '../../css/e/eu1wpcb6n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bzds2mnpm"/><path class="eu1wpcb6n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:video-call-duo-stroke" {...props}></Icon>
