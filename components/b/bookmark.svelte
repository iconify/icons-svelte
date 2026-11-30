<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nbrqecc2z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nbrqecc2z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bookmark" {...props}></Icon>
