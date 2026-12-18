<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gjywe6bpc.css';
import '../../css/v/vbe6mv74m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gjywe6bpc"/><path class="vbe6mv74m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:layer-one-contrast" {...props}></Icon>
