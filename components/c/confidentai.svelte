<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z7we7hb4p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z7we7hb4p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:confidentai" {...props}></Icon>
