<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rbqe4xb4p.css';
import '../../css/i/igmt3dtoc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rbqe4xb4p"/><path class="igmt3dtoc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:award-medal-duo-solid" {...props}></Icon>
