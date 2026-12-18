<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p8b-utblg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="p8b-utblg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:lock-open-solid" {...props}></Icon>
