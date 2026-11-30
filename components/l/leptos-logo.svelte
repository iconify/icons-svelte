<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n2h5pmb1r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n2h5pmb1r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:leptos-logo" {...props}></Icon>
