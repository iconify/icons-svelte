<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dk949rbjw.css';
import '../../css/e/edjo-zvpd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dk949rbjw"/><path class="edjo-zvpd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:camera-duo-solid" {...props}></Icon>
