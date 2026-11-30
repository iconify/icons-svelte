<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bre_0fq7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bre_0fq7u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:backbonejs-logo-filled" {...props}></Icon>
