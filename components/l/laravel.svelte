<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uhsdvabsf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uhsdvabsf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:laravel" {...props}></Icon>
