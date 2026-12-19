<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uoc124buc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uoc124buc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:letter-spacing-2" {...props}></Icon>
