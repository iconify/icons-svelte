<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kj3jf2bge.css';
import '../../css/e/exz4s0b7t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kj3jf2bge"/><path class="exz4s0b7t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:prescription-rx-duo-stroke" {...props}></Icon>
