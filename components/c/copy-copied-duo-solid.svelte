<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l8_jdtj6l.css';
import '../../css/z/zsrfa4b-u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l8_jdtj6l"/><path clip-rule="evenodd" class="zsrfa4b-u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:copy-copied-duo-solid" {...props}></Icon>
