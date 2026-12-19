<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gjywe6bso.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gjywe6bso"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-road" {...props}></Icon>
