<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hgx0uz1ga.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hgx0uz1ga"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:vision-pro" {...props}></Icon>
