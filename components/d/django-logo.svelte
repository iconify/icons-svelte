<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nqk_9uwdv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nqk_9uwdv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:django-logo" {...props}></Icon>
