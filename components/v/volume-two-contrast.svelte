<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r9bnohb6r.css';
import '../../css/k/klufqubgv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r9bnohb6r"/><path class="klufqubgv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:volume-two-contrast" {...props}></Icon>
