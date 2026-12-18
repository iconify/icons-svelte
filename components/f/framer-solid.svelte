<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hpej-_b0t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hpej-_b0t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:framer-solid" {...props}></Icon>
