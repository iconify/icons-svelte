<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/haah4xbtr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="haah4xbtr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:parcel-locker-open" {...props}></Icon>
