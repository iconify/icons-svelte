<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oi5d4o_ho.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oi5d4o_ho"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:syringe-injection-solid" {...props}></Icon>
