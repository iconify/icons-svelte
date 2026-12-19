<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h8230abga.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h8230abga"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sun-7" {...props}></Icon>
