<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/te6qyzfgt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="te6qyzfgt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:eclipse-vertx-logo" {...props}></Icon>
