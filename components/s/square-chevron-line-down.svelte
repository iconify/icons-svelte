<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ccakgdc3f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ccakgdc3f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-line-down" {...props}></Icon>
