<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ime0s6ukw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ime0s6ukw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:instagram-solid" {...props}></Icon>
