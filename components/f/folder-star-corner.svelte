<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bq78m3cov.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bq78m3cov"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-star-corner" {...props}></Icon>
