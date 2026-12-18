<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hpqyi-bzw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="hpqyi-bzw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:user-circle-solid" {...props}></Icon>
