<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y-fk2fbub.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y-fk2fbub"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:jhipster-logo-filled" {...props}></Icon>
