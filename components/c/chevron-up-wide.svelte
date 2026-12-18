<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/za-k6jbae.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="za-k6jbae"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:chevron-up-wide" {...props}></Icon>
