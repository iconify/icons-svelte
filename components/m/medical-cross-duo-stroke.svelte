<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oiyh6hbpf.css';
import '../../css/m/m3nn8oq8s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oiyh6hbpf"/><path class="m3nn8oq8s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:medical-cross-duo-stroke" {...props}></Icon>
