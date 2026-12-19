<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jpnrs-bga.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jpnrs-bga"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-insert-column-before" {...props}></Icon>
