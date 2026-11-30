<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ucu_lkiih.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ucu_lkiih"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:purgecss-logo-filled" {...props}></Icon>
