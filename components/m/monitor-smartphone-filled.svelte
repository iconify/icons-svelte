<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ait3ijxow.css';
import '../../css/e/exothjbwp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ait3ijxow"/><path class="exothjbwp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:monitor-smartphone-filled" {...props}></Icon>
