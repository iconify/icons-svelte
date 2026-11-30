<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z_em6wbea.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z_em6wbea"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bigcommerce-logo" {...props}></Icon>
