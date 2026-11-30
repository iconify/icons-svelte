<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c-s1wrs7x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c-s1wrs7x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-openoffice-logo" {...props}></Icon>
