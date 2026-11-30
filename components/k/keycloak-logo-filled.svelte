<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pmf0ucbfh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pmf0ucbfh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:keycloak-logo-filled" {...props}></Icon>
