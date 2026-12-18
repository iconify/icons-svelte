<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vl_pnt2au.css';
import '../../css/s/swznl7bnd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vl_pnt2au"/><path class="swznl7bnd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:openai-contrast" {...props}></Icon>
