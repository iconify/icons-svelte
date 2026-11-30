<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7k8qg3xz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j7k8qg3xz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:liquibase-logo-filled" {...props}></Icon>
