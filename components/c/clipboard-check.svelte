<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eiw3d7b3n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eiw3d7b3n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:clipboard-check" {...props}></Icon>
