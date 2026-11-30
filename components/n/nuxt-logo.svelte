<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gtphibumy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gtphibumy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nuxt-logo" {...props}></Icon>
