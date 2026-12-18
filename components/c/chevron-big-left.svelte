<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o-bmubqku.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o-bmubqku"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-big-left" {...props}></Icon>
