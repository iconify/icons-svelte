<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/erq4axbio.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="erq4axbio"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:ship-delivery" {...props}></Icon>
