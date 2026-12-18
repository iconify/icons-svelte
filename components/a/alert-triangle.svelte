<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/efeou_boc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="efeou_boc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:alert-triangle" {...props}></Icon>
