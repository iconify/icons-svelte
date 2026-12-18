<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gpigsit-x.css';
import '../../css/x/xizug4jek.css';
import '../../css/x/xcnhm9b7a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gpigsit-x"/><path class="xizug4jek"/><path class="xcnhm9b7a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:headphones-duo-stroke" {...props}></Icon>
