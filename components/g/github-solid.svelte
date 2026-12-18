<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ks63ck0fz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ks63ck0fz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:github-solid" {...props}></Icon>
