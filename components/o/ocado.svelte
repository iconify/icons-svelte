<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tg2wxu78i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tg2wxu78i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg:ocado" {...props}></Icon>
